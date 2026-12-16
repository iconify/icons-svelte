<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/vddxftbby.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="vddxftbby"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="thesvg-color:docker-legacy" {...props}></Icon>
