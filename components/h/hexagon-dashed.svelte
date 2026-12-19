<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/orru29uyn.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="orru29uyn"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:hexagon-dashed" {...props}></Icon>
