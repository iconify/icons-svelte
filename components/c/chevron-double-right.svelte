<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dy2ce7qww.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="dy2ce7qww"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:chevron-double-right" {...props}></Icon>
