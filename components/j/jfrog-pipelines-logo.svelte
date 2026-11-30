<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/oo9_jrbym.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="oo9_jrbym"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:jfrog-pipelines-logo" {...props}></Icon>
