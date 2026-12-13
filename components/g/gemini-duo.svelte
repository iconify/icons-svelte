<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/bx5z86b6r.css';
import '../../css/y/ykzzwh-ac.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="bx5z86b6r secondary"/><path class="primary ykzzwh-ac"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:gemini-duo" {...props}></Icon>
