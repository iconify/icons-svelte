<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/e8bkzfasn.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="e8bkzfasn"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:kotlin-logo" {...props}></Icon>
