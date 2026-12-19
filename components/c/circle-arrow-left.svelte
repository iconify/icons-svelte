<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xt4bqbbia.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="xt4bqbbia"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:circle-arrow-left" {...props}></Icon>
