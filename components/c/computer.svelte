<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/fu6c2_kxr.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="fu6c2_kxr"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:computer" {...props}></Icon>
