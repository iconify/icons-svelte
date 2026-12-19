<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/bhu35ubha.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="bhu35ubha"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:chart-radial-bar-2" {...props}></Icon>
