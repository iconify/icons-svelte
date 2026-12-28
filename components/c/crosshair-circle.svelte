<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/ggn3dmzkj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ggn3dmzkj"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:crosshair-circle" {...props}></Icon>
