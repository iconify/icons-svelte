<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/s-t-1rwgu.css';
import '../../css/w/w0wwoqbpq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="s-t-1rwgu"/><path class="w0wwoqbpq"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:download-down-contrast" {...props}></Icon>
