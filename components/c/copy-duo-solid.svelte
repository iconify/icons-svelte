<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/l8_jdtj6l.css';
import '../../css/g/g5i6n4fop.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="l8_jdtj6l"/><path class="g5i6n4fop"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:copy-duo-solid" {...props}></Icon>
