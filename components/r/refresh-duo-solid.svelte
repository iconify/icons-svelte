<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/ao6ff-bwq.css';
import '../../css/i/i2vl4pb5z.css';
import '../../css/i/idfgftb5x.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ao6ff-bwq"/><path clip-rule="evenodd" class="i2vl4pb5z"/><path clip-rule="evenodd" class="idfgftb5x"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:refresh-duo-solid" {...props}></Icon>
