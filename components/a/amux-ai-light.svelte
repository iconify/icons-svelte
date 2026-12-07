<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/v758ezbaf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":120,"height":90};
const content = `<path class="v758ezbaf"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="thesvg-color:amux-ai-light" {...props}></Icon>
