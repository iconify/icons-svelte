<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/lth5j4bso.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="lth5j4bso"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:collapse-chevrons-lines-horiz" {...props}></Icon>
