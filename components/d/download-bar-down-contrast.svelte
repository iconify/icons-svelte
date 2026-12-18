<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/y1tq_jblw.css';
import '../../css/e/ed7snpunz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="y1tq_jblw"/><path class="ed7snpunz"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:download-bar-down-contrast" {...props}></Icon>
