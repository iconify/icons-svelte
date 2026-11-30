<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/j-mhvdb1c.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="j-mhvdb1c"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:overleaf-logo-filled" {...props}></Icon>
