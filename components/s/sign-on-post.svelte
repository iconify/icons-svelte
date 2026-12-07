<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/n9kg8eb1g.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":15,"height":15};
const content = `<path class="n9kg8eb1g"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pinhead:sign-on-post" {...props}></Icon>
