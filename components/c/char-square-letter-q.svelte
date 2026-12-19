<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/prd3cqbch.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="prd3cqbch"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:char-square-letter-q" {...props}></Icon>
