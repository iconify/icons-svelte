<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/ailarx0db.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":15,"height":15};
const content = `<path class="ailarx0db"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pinhead:sad-face-in-circle" {...props}></Icon>
