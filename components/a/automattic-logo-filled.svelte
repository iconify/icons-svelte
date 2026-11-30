<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/izhln2b9t.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="izhln2b9t"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:automattic-logo-filled" {...props}></Icon>
