<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dr6uhm91n.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="dr6uhm91n"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:news-yen" {...props}></Icon>
