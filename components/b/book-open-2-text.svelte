<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/sb7dunnmi.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="sb7dunnmi"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:book-open-2-text" {...props}></Icon>
