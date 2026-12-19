<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tb6o5p6-z.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="tb6o5p6-z"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:circle-dashed-arrow-up-right" {...props}></Icon>
