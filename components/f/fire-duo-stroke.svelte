<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/ni6ko-bep.css';
import '../../css/n/n98wclb3b.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ni6ko-bep"/><path class="n98wclb3b"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:fire-duo-stroke" {...props}></Icon>
