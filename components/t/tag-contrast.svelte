<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/qsruocbmi.css';
import '../../css/c/c6lg_22eo.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="qsruocbmi"/><path class="c6lg_22eo"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:tag-contrast" {...props}></Icon>
