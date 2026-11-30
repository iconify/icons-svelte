<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/wsw9_lbda.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="wsw9_lbda"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:freecodecamp-logo" {...props}></Icon>
