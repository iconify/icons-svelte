<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cpyxqbbci.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="cpyxqbbci"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="selfhst:heritage-genealogy-light" {...props}></Icon>
