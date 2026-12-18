<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/pcout2bqe.css';
import '../../css/j/j4a2n0bks.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="pcout2bqe"/><path class="j4a2n0bks"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:home-alt-contrast" {...props}></Icon>
