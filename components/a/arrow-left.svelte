<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/sj5odtb9i.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="sj5odtb9i"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:arrow-left" {...props}></Icon>
