<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jsr1cqg-d.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="jsr1cqg-d"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:filter-simple-plus" {...props}></Icon>
