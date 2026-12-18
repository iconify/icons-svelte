<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/w0coyybho.css';
import '../../css/c/clekb59to.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="w0coyybho"/><path class="clekb59to"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:cloud-arrow-download-contrast" {...props}></Icon>
