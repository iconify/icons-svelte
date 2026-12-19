<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/o9nc3k-1s.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="o9nc3k-1s"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:folders-2" {...props}></Icon>
