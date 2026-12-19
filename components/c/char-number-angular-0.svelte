<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/h40uzsxau.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="h40uzsxau"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:char-number-angular-0" {...props}></Icon>
