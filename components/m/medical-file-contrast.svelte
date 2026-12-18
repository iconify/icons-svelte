<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/pdu38qfnx.css';
import '../../css/v/vxgsi3o8i.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="pdu38qfnx"/><path class="vxgsi3o8i"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:medical-file-contrast" {...props}></Icon>
