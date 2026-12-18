<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dybgbnb2o.css';
import '../../css/g/ghtlj_brh.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="dybgbnb2o"/><path class="ghtlj_brh"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:pencil-edit-contrast" {...props}></Icon>
