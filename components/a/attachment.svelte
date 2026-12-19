<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/abqvm3snb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="abqvm3snb"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:attachment" {...props}></Icon>
