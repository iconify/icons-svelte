<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/wj_n8hboy.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="wj_n8hboy"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:medical-file" {...props}></Icon>
