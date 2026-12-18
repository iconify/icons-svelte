<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/emq6qdbxp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="emq6qdbxp"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:plus-square-solid" {...props}></Icon>
