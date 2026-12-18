<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/bj-g2rw-t.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="bj-g2rw-t"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:ufo" {...props}></Icon>
