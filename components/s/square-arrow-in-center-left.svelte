<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/b49kmxots.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="b49kmxots"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:square-arrow-in-center-left" {...props}></Icon>
