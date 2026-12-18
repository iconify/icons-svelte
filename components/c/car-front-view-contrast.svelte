<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/ku3hctbql.css';
import '../../css/u/u0_wx6brx.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ku3hctbql"/><path class="u0_wx6brx"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:car-front-view-contrast" {...props}></Icon>
