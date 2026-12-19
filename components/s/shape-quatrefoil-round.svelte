<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/u6o6qgbsx.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="u6o6qgbsx"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:shape-quatrefoil-round" {...props}></Icon>
