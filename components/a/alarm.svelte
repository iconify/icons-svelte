<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/f1v286bxx.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="f1v286bxx"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:alarm" {...props}></Icon>
