<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/b0a_hv-nm.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="b0a_hv-nm"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:layout-2-blocks-horiz" {...props}></Icon>
