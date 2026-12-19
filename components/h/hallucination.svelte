<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/u6y_g6bwe.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="u6y_g6bwe"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:hallucination" {...props}></Icon>
