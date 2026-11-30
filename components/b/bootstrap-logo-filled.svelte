<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/pfr3nebgf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="pfr3nebgf"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:bootstrap-logo-filled" {...props}></Icon>
