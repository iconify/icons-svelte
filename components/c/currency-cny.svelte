<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/bgg2qgwvg.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="bgg2qgwvg"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:currency-cny" {...props}></Icon>
