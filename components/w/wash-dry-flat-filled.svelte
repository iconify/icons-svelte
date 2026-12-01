<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/a2m85wlit.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="a2m85wlit"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:wash-dry-flat-filled" {...props}></Icon>
