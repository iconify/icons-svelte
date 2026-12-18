<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hedzpvb0v.css';
import '../../css/o/obtflc9ou.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="hedzpvb0v"/><path class="obtflc9ou"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:star-duo-solid" {...props}></Icon>
