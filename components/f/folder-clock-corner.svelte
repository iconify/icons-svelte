<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/foo5tqbdz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="foo5tqbdz"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:folder-clock-corner" {...props}></Icon>
