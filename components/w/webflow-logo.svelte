<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/gtdwu5lnb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="gtdwu5lnb"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:webflow-logo" {...props}></Icon>
