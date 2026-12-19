<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hyx7jgbab.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="hyx7jgbab"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:select" {...props}></Icon>
