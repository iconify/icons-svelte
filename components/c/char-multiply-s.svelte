<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/gziizrbgv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="gziizrbgv"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:char-multiply-s" {...props}></Icon>
