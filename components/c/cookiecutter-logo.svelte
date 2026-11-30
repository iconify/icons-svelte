<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dm5ez4b9j.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="dm5ez4b9j"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:cookiecutter-logo" {...props}></Icon>
