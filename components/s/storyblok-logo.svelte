<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/aq_nksbjj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="aq_nksbjj"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:storyblok-logo" {...props}></Icon>
