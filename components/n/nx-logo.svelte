<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/to04ncbgh.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="to04ncbgh"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:nx-logo" {...props}></Icon>
