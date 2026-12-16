<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/kav9-eblv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="kav9-eblv"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:bluetooth-connected-solid" {...props}></Icon>
