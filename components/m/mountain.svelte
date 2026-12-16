<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/rt1wd4mtg.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="rt1wd4mtg"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="meteor-icons:mountain" {...props}></Icon>
