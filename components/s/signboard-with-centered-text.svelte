<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jjnlgw9uy.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":15,"height":15};
const content = `<path class="jjnlgw9uy"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pinhead:signboard-with-centered-text" {...props}></Icon>
