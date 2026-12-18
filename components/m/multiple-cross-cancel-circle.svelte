<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/n2yzh5h5o.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="n2yzh5h5o"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:multiple-cross-cancel-circle" {...props}></Icon>
