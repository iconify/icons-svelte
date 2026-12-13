<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cnpa5sdvw.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="cnpa5sdvw"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="meteor-icons:search-sparkle" {...props}></Icon>
