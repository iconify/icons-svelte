<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/bvw0tpa2g.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="bvw0tpa2g"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:railway-logo-filled" {...props}></Icon>
