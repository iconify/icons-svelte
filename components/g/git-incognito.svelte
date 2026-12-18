<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/klta4wbnx.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":64,"height":64};
const content = `<path class="klta4wbnx"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="thesvg-color:git-incognito" {...props}></Icon>
