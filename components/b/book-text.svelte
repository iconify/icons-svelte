<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/lnlaz9mts.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="lnlaz9mts"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="vadivam:book-text" {...props}></Icon>
