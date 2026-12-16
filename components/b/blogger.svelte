<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/fzn58fb1i.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="fzn58fb1i"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="meteor-icons:blogger" {...props}></Icon>
