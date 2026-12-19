<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/u5u2bhsjv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="u5u2bhsjv"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:mobile-app" {...props}></Icon>
