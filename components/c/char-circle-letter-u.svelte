<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cg_xi5ghh.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="cg_xi5ghh"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:char-circle-letter-u" {...props}></Icon>
