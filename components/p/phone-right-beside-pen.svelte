<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/ya2qbu7os.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":15,"height":15};
const content = `<path class="ya2qbu7os"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pinhead:phone-right-beside-pen" {...props}></Icon>
