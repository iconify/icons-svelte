<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/z3fp2aciv.css';
import '../../css/e/e7ksoccgz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="z3fp2aciv"/><path class="e7ksoccgz"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:calendar-duo-stroke" {...props}></Icon>
