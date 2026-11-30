<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/rsb8hxbtn.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="rsb8hxbtn"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:wagtail-logo-filled" {...props}></Icon>
