<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dkzv_j0bg.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="dkzv_j0bg"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:brackets-curly-more" {...props}></Icon>
