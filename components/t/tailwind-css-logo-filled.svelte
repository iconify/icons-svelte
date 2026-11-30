<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/lmkt9dbbp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="lmkt9dbbp"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:tailwind-css-logo-filled" {...props}></Icon>
