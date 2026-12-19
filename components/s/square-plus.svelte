<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/evu6wbfri.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="evu6wbfri"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:square-plus" {...props}></Icon>
