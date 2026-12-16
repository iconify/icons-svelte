<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/kiqk7ub5g.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":15,"height":15};
const content = `<path class="kiqk7ub5g"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pinhead:tired-face-with-sweat-in-circle" {...props}></Icon>
