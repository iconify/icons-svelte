<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/obk7f947d.css';
import '../../css/l/lkgy5jbrd.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="obk7f947d"/><path class="lkgy5jbrd"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:arrow-up-contrast" {...props}></Icon>
