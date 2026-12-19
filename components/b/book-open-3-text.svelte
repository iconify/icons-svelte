<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/f2klc1bcl.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="f2klc1bcl"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:book-open-3-text" {...props}></Icon>
