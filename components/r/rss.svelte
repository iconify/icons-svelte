<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hstdw2bow.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="hstdw2bow"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:rss" {...props}></Icon>
