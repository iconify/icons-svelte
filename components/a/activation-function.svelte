<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/ist9t6blf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ist9t6blf"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:activation-function" {...props}></Icon>
