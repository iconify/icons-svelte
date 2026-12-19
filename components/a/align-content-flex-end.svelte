<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/arqh0ngrj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="arqh0ngrj"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:align-content-flex-end" {...props}></Icon>
