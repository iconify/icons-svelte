<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/x8mmebswj.css';
import '../../css/f/f00cqtphf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="x8mmebswj"/><path class="f00cqtphf"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:home-simple-duo-solid" {...props}></Icon>
