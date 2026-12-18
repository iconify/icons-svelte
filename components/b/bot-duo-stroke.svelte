<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/ni5_h2gqf.css';
import '../../css/t/te-aabcko.css';
import '../../css/s/sdzixob3b.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ni5_h2gqf"/><path class="te-aabcko"/><path class="sdzixob3b"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:bot-duo-stroke" {...props}></Icon>
