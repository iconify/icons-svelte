<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/a1xlncbjl.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="a1xlncbjl"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:home-roof-line" {...props}></Icon>
