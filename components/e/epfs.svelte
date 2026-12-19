<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/c75497bjq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="c75497bjq"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:epfs" {...props}></Icon>
