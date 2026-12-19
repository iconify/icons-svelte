<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/c47vth0oy.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="c47vth0oy"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:git-merge-conflict" {...props}></Icon>
