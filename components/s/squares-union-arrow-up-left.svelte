<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/k79feob9g.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="k79feob9g"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:squares-union-arrow-up-left" {...props}></Icon>
