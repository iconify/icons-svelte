<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/n6s173b8s.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="n6s173b8s"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:recycle-square-euro" {...props}></Icon>
