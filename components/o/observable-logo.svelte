<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/fqf0xibru.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="fqf0xibru"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:observable-logo" {...props}></Icon>
