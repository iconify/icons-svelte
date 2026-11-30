<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/z23c4bbnu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="z23c4bbnu"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:fsharp-logo-filled" {...props}></Icon>
