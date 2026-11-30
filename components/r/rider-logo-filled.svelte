<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/e16nf7btg.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="e16nf7btg"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:rider-logo-filled" {...props}></Icon>
