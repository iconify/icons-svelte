<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/a1tg92b5t.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="a1tg92b5t"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:border-left" {...props}></Icon>
