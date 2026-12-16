<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/f__n_fh8c.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="f__n_fh8c"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="meteor-icons:language" {...props}></Icon>
