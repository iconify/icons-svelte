<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/f031jxjlr.css';
import '../../css/y/y-7f4vbdd.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="f031jxjlr"/><path class="y-7f4vbdd"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:home-simple-contrast" {...props}></Icon>
