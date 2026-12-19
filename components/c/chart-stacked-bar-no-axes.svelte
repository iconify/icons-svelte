<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/d47t-achn.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="d47t-achn"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:chart-stacked-bar-no-axes" {...props}></Icon>
