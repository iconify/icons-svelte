<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/ke3jgobxz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ke3jgobxz"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:capsule-2" {...props}></Icon>
