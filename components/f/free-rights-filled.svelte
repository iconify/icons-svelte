<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cq30twtoz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="cq30twtoz"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:free-rights-filled" {...props}></Icon>
