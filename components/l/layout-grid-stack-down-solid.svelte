<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/ogklg204n.css';
import '../../css/a/a5qsefbhi.css';
import '../../css/j/j-439ubjr.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ogklg204n"/><path class="a5qsefbhi"/><path class="j-439ubjr"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:layout-grid-stack-down-solid" {...props}></Icon>
