<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/avgjqpbue.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="avgjqpbue"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:storyblok-logo-filled" {...props}></Icon>
