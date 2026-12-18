<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/oeth1n_7j.css';
import '../../css/c/c_9p2xb_v.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="oeth1n_7j"/><path class="c_9p2xb_v"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:youtube" {...props}></Icon>
