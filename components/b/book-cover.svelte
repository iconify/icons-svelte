<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/gcoezffph.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="gcoezffph"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:book-cover" {...props}></Icon>
