<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/a4fo1mbhz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="a4fo1mbhz"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:american-football" {...props}></Icon>
