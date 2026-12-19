<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/o7mvyzbct.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="o7mvyzbct"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:layout-2-columns-3-rows-tall" {...props}></Icon>
