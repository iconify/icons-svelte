<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cv395_zka.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="cv395_zka"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:stock" {...props}></Icon>
