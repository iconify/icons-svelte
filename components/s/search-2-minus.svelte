<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/chbavtbgf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="chbavtbgf"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:search-2-minus" {...props}></Icon>
