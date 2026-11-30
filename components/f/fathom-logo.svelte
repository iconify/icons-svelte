<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/bodkr6bsr.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="bodkr6bsr"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:fathom-logo" {...props}></Icon>
